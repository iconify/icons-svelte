<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tdafa8bro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tdafa8bro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:skaffold-logo-filled" {...props}></Icon>
