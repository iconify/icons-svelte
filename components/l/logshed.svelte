<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/boyc69bsv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="boyc69bsv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:logshed" {...props}></Icon>
