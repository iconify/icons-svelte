<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q_djoxbhw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q_djoxbhw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-2" {...props}></Icon>
