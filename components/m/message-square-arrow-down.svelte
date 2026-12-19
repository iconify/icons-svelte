<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o21p_jglu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o21p_jglu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-arrow-down" {...props}></Icon>
