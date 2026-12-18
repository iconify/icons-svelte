<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k_rs88b6d.css';
import '../../css/k/krf922bnc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k_rs88b6d"/><path class="krf922bnc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chat-contrast" {...props}></Icon>
