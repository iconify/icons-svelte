<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qexwz3bbx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qexwz3bbx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-attachment" {...props}></Icon>
