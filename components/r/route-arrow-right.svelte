<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tdv21jbsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tdv21jbsa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:route-arrow-right" {...props}></Icon>
