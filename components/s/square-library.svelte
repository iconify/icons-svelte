<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/umqfcs4dy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="umqfcs4dy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-library" {...props}></Icon>
