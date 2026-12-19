<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eur1a4jvt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eur1a4jvt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-user-close" {...props}></Icon>
