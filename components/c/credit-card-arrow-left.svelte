<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/opq8z6f5a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="opq8z6f5a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:credit-card-arrow-left" {...props}></Icon>
