<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hvuk4w5ud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hvuk4w5ud"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-cross-line" {...props}></Icon>
