<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f877v4r2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f877v4r2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-merge-left" {...props}></Icon>
