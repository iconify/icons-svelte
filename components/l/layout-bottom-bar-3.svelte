<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/efmf1w62o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="efmf1w62o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-bottom-bar-3" {...props}></Icon>
