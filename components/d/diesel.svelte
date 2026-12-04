<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gt0utnlwr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gt0utnlwr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:diesel" {...props}></Icon>
