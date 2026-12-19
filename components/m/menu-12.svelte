<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zy_7j3bjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zy_7j3bjg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-12" {...props}></Icon>
