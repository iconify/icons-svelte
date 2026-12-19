<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gnb1zsb6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gnb1zsb6u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-square-overlap" {...props}></Icon>
