<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wcg9d6bvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wcg9d6bvy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:just-logo" {...props}></Icon>
