<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sjzkb6bmb.css';
import '../../css/p/pvamp1boo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="sjzkb6bmb"/><path class="pvamp1boo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:troubleshoot-contrast" {...props}></Icon>
