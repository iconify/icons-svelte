<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rg-vh3abq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rg-vh3abq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:compass" {...props}></Icon>
