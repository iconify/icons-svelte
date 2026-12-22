<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/o/oy6ynab7y.css';
import '../../css/n/nrxxtacxj.css';
import '../../css/b/b21vr9tom.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="oy6ynab7y"/><path class="nrxxtacxj"/><path class="b21vr9tom"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:asterisk" {...props}></Icon>
