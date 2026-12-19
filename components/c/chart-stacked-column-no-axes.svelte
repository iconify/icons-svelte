<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uzlkvzmco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uzlkvzmco"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-stacked-column-no-axes" {...props}></Icon>
