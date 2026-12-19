<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nhajerm5w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nhajerm5w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:web-code" {...props}></Icon>
