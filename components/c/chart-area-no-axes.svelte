<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pku_qbckr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pku_qbckr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-area-no-axes" {...props}></Icon>
