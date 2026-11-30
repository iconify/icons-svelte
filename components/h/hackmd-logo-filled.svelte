<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/me5tgx6bt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="me5tgx6bt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hackmd-logo-filled" {...props}></Icon>
