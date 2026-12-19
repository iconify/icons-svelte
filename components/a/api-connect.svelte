<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oiitb-cfg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oiitb-cfg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:api-connect" {...props}></Icon>
