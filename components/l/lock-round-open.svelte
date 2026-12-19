<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jlslx5-rc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jlslx5-rc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lock-round-open" {...props}></Icon>
