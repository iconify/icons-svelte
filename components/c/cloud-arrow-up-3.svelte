<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n26e_0bao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n26e_0bao"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-arrow-up-3" {...props}></Icon>
