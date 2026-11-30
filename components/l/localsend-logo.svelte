<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h1jlaebza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h1jlaebza"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:localsend-logo" {...props}></Icon>
