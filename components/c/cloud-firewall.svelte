<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lf-y_tv4p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lf-y_tv4p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-firewall" {...props}></Icon>
