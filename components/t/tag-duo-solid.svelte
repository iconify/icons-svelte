<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b4odi06gn.css';
import '../../css/h/h4_y1qbfp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b4odi06gn"/><path class="h4_y1qbfp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:tag-duo-solid" {...props}></Icon>
