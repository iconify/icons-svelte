<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fnp1-pydu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fnp1-pydu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-7" {...props}></Icon>
