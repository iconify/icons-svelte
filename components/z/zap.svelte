<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w91odab3m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w91odab3m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:zap" {...props}></Icon>
