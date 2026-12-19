<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ohr6sbcuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ohr6sbcuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-right-bracket" {...props}></Icon>
