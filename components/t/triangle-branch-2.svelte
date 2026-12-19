<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o9lb4ccxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o9lb4ccxt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:triangle-branch-2" {...props}></Icon>
