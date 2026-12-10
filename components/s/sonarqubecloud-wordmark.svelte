<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hplm-wbqz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="hplm-wbqz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:sonarqubecloud-wordmark" {...props}></Icon>
