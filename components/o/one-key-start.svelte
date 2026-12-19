<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qo-2bgbkj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qo-2bgbkj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:one-key-start" {...props}></Icon>
