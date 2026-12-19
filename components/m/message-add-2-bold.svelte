<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8zs_cc5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o8zs_cc5o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-add-2-bold" {...props}></Icon>
