<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lusm7j3qs.css';
import '../../css/r/rnk73bcbo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lusm7j3qs"/><path class="rnk73bcbo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:wallet-contrast" {...props}></Icon>
