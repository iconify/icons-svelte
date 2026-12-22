<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/di6rydb5c.css';
import '../../css/m/mo7t5n3sk.css';
import '../../css/u/ucvmwobkg.css';
import '../../css/e/eotmn9b9v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="di6rydb5c"/><path class="mo7t5n3sk"/><path class="ucvmwobkg"/><path class="eotmn9b9v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:knative" {...props}></Icon>
