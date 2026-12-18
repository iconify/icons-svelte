<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x95000byy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x95000byy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:flash" {...props}></Icon>
