<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qvvay70oa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qvvay70oa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:square-root" {...props}></Icon>
