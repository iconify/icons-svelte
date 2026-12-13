<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x9fq2rb_a.css';
import '../../css/f/fk9pm9y9u.css';
import '../../css/z/zkxp1j4hp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="x9fq2rb_a"/><path class="fk9pm9y9u"/><path class="zkxp1j4hp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:statamic" {...props}></Icon>
