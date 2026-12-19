<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/keq-3qx6g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="keq-3qx6g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-lightning-l" {...props}></Icon>
