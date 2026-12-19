<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dw7evzigx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dw7evzigx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-tilde" {...props}></Icon>
