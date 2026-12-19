<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uf9kwfb-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uf9kwfb-n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-items-stretch" {...props}></Icon>
