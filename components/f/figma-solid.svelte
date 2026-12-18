<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vukjfvbdl.css';
import '../../css/v/vquihnb0p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vukjfvbdl"/><path class="vquihnb0p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:figma-solid" {...props}></Icon>
