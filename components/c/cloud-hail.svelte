<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pugahttmg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pugahttmg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:cloud-hail" {...props}></Icon>
