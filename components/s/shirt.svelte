<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ult-o-ska.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ult-o-ska"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:shirt" {...props}></Icon>
