<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_fgz7_gk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n_fgz7_gk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-left-line" {...props}></Icon>
