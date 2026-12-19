<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/muuk4doto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="muuk4doto"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-line" {...props}></Icon>
