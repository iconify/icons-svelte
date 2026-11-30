<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zibm6nbfv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zibm6nbfv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:the-algorithms-logo" {...props}></Icon>
