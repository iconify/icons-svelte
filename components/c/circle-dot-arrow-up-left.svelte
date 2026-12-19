<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uq4zvcndw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uq4zvcndw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot-arrow-up-left" {...props}></Icon>
