<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yil27ibey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yil27ibey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:elegoo-orangestorm-giga" {...props}></Icon>
