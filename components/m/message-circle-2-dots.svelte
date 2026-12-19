<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4_z83g9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h4_z83g9o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-2-dots" {...props}></Icon>
