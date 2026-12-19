<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ifsqc85ca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ifsqc85ca"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-stacked-plus" {...props}></Icon>
