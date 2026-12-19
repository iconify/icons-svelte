<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c47kt8bcc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c47kt8bcc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-radar-2" {...props}></Icon>
