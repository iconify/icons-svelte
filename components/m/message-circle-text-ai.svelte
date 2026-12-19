<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_1adgewa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_1adgewa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-text-ai" {...props}></Icon>
