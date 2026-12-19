<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yhp4wpdml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yhp4wpdml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot-arrow-up" {...props}></Icon>
