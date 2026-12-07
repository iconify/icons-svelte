<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqw_jxz5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqw_jxz5x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:braces-sigma" {...props}></Icon>
