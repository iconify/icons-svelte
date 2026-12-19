<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/soixpd1cc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="soixpd1cc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rewind-10s" {...props}></Icon>
