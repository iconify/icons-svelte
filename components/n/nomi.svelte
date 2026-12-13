<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sajrplb-y.css';
import '../../css/p/phte4nbix.css';
import '../../css/s/suz_rvesx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="sajrplb-y"/><path class="phte4nbix"/><path class="suz_rvesx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:nomi" {...props}></Icon>
