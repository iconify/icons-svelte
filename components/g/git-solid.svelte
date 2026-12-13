<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ku_lbkbhm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ku_lbkbhm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:git-solid" {...props}></Icon>
