<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ycbe8bbml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ycbe8bbml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:sumup" {...props}></Icon>
