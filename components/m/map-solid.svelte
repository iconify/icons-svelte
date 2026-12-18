<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qw6giccfp.css';
import '../../css/r/rql58zb7o.css';
import '../../css/j/ja-10tt8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qw6giccfp"/><path class="rql58zb7o"/><path class="ja-10tt8j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:map-solid" {...props}></Icon>
