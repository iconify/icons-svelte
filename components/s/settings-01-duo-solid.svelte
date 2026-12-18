<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eeeagebxh.css';
import '../../css/x/xu1fe8k_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eeeagebxh"/><path class="xu1fe8k_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:settings-01-duo-solid" {...props}></Icon>
