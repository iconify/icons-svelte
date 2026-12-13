<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vb86psb-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vb86psb-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:message-dots" {...props}></Icon>
