<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q2y56ccql.css';
import '../../css/s/sdr5a9bse.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q2y56ccql"/><path class="sdr5a9bse"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-duo-stroke" {...props}></Icon>
