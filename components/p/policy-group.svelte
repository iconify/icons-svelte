<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vpij8fbac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vpij8fbac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:policy-group" {...props}></Icon>
