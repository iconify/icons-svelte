<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jg5r9urjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jg5r9urjy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-left-2" {...props}></Icon>
