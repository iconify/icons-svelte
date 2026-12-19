<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ckra2k-gg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ckra2k-gg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clipboard-list" {...props}></Icon>
