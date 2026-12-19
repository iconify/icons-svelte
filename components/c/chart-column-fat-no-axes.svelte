<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fs8krjb5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fs8krjb5g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-column-fat-no-axes" {...props}></Icon>
