<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5-foz-fl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5-foz-fl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:unlimited-outline" {...props}></Icon>
