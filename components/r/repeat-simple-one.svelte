<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k-eavw8_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k-eavw8_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat-simple-one" {...props}></Icon>
