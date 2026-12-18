<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/we4uoibot.css';
import '../../css/u/uad3v2b7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="we4uoibot"/><path class="uad3v2b7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-like-duo-solid" {...props}></Icon>
