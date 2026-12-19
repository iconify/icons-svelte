<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/azr2d9v4v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="azr2d9v4v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-branch-down" {...props}></Icon>
