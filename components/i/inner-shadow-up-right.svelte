<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-u6ci-sn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-u6ci-sn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inner-shadow-up-right" {...props}></Icon>
