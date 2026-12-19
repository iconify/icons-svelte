<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om77u5b8l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="om77u5b8l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3d-ai" {...props}></Icon>
