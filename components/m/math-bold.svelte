<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mk-jbukrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mk-jbukrx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:math-bold" {...props}></Icon>
