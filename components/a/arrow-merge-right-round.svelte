<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kase9-b5l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kase9-b5l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-merge-right-round" {...props}></Icon>
