<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/n/nrfpisb1w.css';
import '../../css/i/i8z3d-bxv.css';
import '../../css/o/o5mxpr7xj.css';
import '../../css/q/qzw0vbc1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="nrfpisb1w"/><path class="i8z3d-bxv"/><path class="o5mxpr7xj"/><path class="qzw0vbc1i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:mouse-pointer-click" {...props}></Icon>
