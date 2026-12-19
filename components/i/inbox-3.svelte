<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ms__krbep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ms__krbep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inbox-3" {...props}></Icon>
