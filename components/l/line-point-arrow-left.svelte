<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g5-_tfk9i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g5-_tfk9i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-point-arrow-left" {...props}></Icon>
