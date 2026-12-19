<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/seyb144qk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="seyb144qk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-cross-line-right" {...props}></Icon>
