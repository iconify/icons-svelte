<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eo492bbyy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eo492bbyy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-roof-door-open" {...props}></Icon>
