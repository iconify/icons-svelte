<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l67x8vued.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l67x8vued"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-smile" {...props}></Icon>
