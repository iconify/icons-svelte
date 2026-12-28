<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h0iwoabte.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h0iwoabte"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:tree-deciduous" {...props}></Icon>
