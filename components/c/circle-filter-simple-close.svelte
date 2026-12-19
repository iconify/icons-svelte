<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jfeewgb5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jfeewgb5n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-filter-simple-close" {...props}></Icon>
