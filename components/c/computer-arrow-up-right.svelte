<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x9k3ubboq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x9k3ubboq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer-arrow-up-right" {...props}></Icon>
