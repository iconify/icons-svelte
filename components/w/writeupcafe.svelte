<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cvrwhh9zj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cvrwhh9zj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:writeupcafe" {...props}></Icon>
