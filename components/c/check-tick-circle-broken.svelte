<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zsnn44b5w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zsnn44b5w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-circle-broken" {...props}></Icon>
