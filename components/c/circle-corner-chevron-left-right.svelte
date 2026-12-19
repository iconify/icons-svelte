<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q9q2k9buh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q9q2k9buh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-corner-chevron-left-right" {...props}></Icon>
