<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn-ak-b4t.css';
import '../../css/n/nldrosbfq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xn-ak-b4t"/><path class="nldrosbfq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-rain-contrast" {...props}></Icon>
