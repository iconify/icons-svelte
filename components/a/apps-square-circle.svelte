<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lyq74-cll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lyq74-cll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-square-circle" {...props}></Icon>
