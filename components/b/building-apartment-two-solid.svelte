<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mwb_u4bfd.css';
import '../../css/x/xwxc-7vwv.css';
import '../../css/k/k3zs7gbfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mwb_u4bfd"/><path class="xwxc-7vwv"/><path clip-rule="evenodd" class="k3zs7gbfb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:building-apartment-two-solid" {...props}></Icon>
