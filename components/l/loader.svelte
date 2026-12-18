<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ez-rqei3g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ez-rqei3g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:loader" {...props}></Icon>
