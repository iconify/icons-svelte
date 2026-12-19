<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/opm32jyaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="opm32jyaj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-arrow-up" {...props}></Icon>
