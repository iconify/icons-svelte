<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/acbh9xbly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="acbh9xbly"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-bar-fat" {...props}></Icon>
