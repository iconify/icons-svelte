<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xkd2s70gy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="xkd2s70gy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:copy-copied-solid" {...props}></Icon>
