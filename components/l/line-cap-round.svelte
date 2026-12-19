<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nys5aorne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nys5aorne"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-cap-round" {...props}></Icon>
