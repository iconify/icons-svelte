<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b7ykobb8x.css';
import '../../css/n/nmk_rc0kg.css';
import '../../css/m/m2yqdj17k.css';
import '../../css/b/bmag5rjhj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="b7ykobb8x"/><path class="nmk_rc0kg"/><path class="m2yqdj17k"/><path class="bmag5rjhj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:goravel-wordmark" {...props}></Icon>
