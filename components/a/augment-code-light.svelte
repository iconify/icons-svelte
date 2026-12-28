<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w07avqqln.css';
import '../../css/t/tp1lwkbxq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="w07avqqln"/><path class="tp1lwkbxq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:augment-code-light" {...props}></Icon>
