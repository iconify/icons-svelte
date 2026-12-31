<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rq8y_n2ue.css';
import '../../css/v/vkor8ccry.css';
import '../../css/g/ge9sfxb1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="rq8y_n2ue"/><path class="vkor8ccry"/><path class="ge9sfxb1i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-icon-theme:js-beautify" {...props}></Icon>
