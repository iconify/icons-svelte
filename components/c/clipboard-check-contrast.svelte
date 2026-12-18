<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zmbpf0bgs.css';
import '../../css/z/z3w-7o2kp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zmbpf0bgs"/><path class="z3w-7o2kp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clipboard-check-contrast" {...props}></Icon>
