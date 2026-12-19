<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-dkclbhe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l-dkclbhe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-column-settings" {...props}></Icon>
