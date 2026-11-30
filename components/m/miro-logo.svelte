<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zxwu5rbvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zxwu5rbvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:miro-logo" {...props}></Icon>
